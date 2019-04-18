Welcome to the react-twoo wiki!

`import React from 'react';
import {clamp} from '../../../core/utils/MathUtil';
import Image from './Image';
import ReactBeeldBendFilter from './filters/BeeldBendFilter/ReactBeeldBendFilter';
import CartoonBeeldFilter from './filters/BeeldBendFilter/BeeldBendFilter';
import BeeldBendFilter from './filters/CartoonBeeldFilter/CartoonBeeldFilter';
import ReactCartoonBeeldFilter from './filters/CartoonBeeldFilter/ReactCartoonBeeldFilter';
import StaticContainer from 'react-static-container'
import IntersectionObserver from './IntersectionObserver';
import IntersectionObservable from './IntersectionObservable';
import useIntersectionObservable from './useIntersectionObservable';
import {SCROLL_VELOCITY$} from './../../../global';
import Hover from './Hover';
import AnimateProps from './AnimateProps';
import IsInStage from './IsInStage';
import moize from 'moize';
import FpsController from 'FpsController'

const fpsController = new FpsController()
const AnimatedReactBeeldBendFilter = AnimateProps(false,false,false)(ReactBeeldBendFilter);
const AnimatedReactCartoonBeeldFilter = AnimateProps()(ReactCartoonBeeldFilter);
import 'rxjs-addons/add/operator/rxjs-spring-value';
import omit from 'lodash.omit';
import shallowequal from 'shallowequal';
import RxObserver from 'rxjs-react/rx-observer';
import Subscriber from 'rxjs-react/subscriber';
import {map} from 'rxjs/operators';
import { race } from 'rxjs/observable/race';
import { merge } from 'rxjs/observable/merge';

import { Observable } from 'rxjs/Observable';

import * as  PIXI from 'pixi.js';

import {touchEvent} from 'rxjs-addons/observable/touchEvent';

import StaticComponent from 'react-static-container'

import {
  useEffect,
  useRef,
  useObservable,
  useState,
  rxjsHooks,
} from 'hooks';

const AnimatedReactBeeldBendFilter$ = RxObserver(true)(AnimateProps(false,false,false)(ReactBeeldBendFilter));
// const Div$ = RxObserver(true)(props=><div {...props}/>);
const Div$ = RxObserver(true)(({children,...props})=>React.createElement('div',{...props,ref:props.forwardedRef},children));
const RxCartoonBeeldFilter = RxObserver()(CartoonBeeldFilter);

// const AnimatedReactBeeldBendFilter$ = RxObserver(true)((props)=>{
//     let obj = {...props}
//     Object.keys(obj).forEach(key => obj[key] === undefined ? delete obj[key] : '');
    
//     console.log('RxReactBeeldBendFilter',props.scale,props)
//     return <ReactBeeldBendFilter 
//             {...obj}
//            // scale={scale}
//          >{props.children}</ReactBeeldBendFilter>
//   })

var id = 0
const Mesh = (props)=>{
  const [mesh,setMesh] = useState(null,(m)=>{
    
  });

  useEffect(()=>{
    id ++
    if(mesh && mesh.parent !== null ){
      var count = 0;
      const originalVertices = mesh.vertices.slice(0);
      function animateMesh(){

        mesh._raf = !mesh._destroyed && props.isInStage && requestAnimationFrame(animateMesh);
        count += 0.15;
        if(mesh.parent == null)return
        if(!fpsController.checkfps(15,props.src)) return
        if ( mesh && mesh.vertices ) { 
            for (let i = 0; i < mesh.vertices.length; i++) {
            mesh.vertices[i] = originalVertices[i] + (3 * Math.cos(count + i * 0.15));
            }
          }
      }
      animateMesh()
    }
    return function clear(){
    }
  },[mesh])
  console.log('intersects::render mesh!!!!!!')
  return(<img style={{backgroundSize:'cover'}} onMesh={setMesh}
    //cashAsBitmap={true}
    { ...props}
    enableMesh={true}
   />)
}

// const MeshMoize = moize.react(Mesh)
const MeshMoize = rxjsHooks()(moize.react(Mesh));

export function useHover(ref,subscribe){
    const [hover,setHover,hover$] = useObservable(touchEvent(ref,['mouseenter','mouseleave']).map(({type})=>type === 'mouseenter').debug('hover'),subscribe)
    const [click,setClick,click$] = useObservable(touchEvent(ref,['mousepress']).debug('mousepress').debug('press'),subscribe)

    return [hover,hover$]
}

function getTensiton(val){
    if (typeof val === "boolean"){
        return val ? 100 : 0
    }
    return val/10;
}
const ImageBendHookUse = ({x,y,src,width,height}) =>
{
    const [observer,setTarget] = useIntersectionObservable();

    const [ref,forwardRef,ref$] = useObservable();
    const [hover,hover$] = useHover(ref$,true)//,(v)=>console.log('vvvvvv',v));
    const offset$ = useObservable(SCROLL_VELOCITY$.map(v=>clamp((v)*10,-100,100)))[2];
    // const color$ = useObservable(hover$.map(v=>v ? 1: 0).tween(400,{easing:'elasticOut'}))[2]
    
    // console.log('ImageBendHookUse',ref,hover)
    // const cartoon = new CartoonBeeldFilter()
    // const bend = new BeeldBendFilter()
    // filter.offset = 100;
    // bend.tension = 100;
     
    return (
        <div 
       
        ref={forwardRef}
        width={width}
        height={height}
        zIndex={999999}
        accessibleTitle={'read more'}
        accessibleHint={`${x} -- ${y}`}
        accessible = {true}
        interactive = {true}
        button={true}
        cursor={'pointer'}
        //style={{background:'#00ff00'}}
        >
        
    <AnimatedReactBeeldBendFilter$
        transition={'scale 300ms spring, tension 300ms springSmoot'}
        padding={100}
        map={{tension:['tension',x =>clamp(x/100,-5,5)]}}
        // tension={merge(hover$,offset$).pipe(map(x=>getTensiton(x)))}
        tension={merge(hover$).pipe(map(hover=>hover ? 100 : 0))}
        //
        center={offset$.map(x=>(.5+x/100)).map(x=>([.5,x]))}
        // scale={observer.map(({intersects})=>({x:1,y: intersects ? 1 :1.1}))}
        // scale={observer.startWith({x:1,y:1}).map(({intersects})=>({x:1,y: intersects ? 1 :2}))}
        // scale={observer.startWith({x:1,y:1}).map((x)=>({x:1,y:1}))}
       // scale={{x:1,y: intersects ? 1 :2}}   
        >
      
        <div
        ref={(x)=>{setTarget(x)}}
        x={x}
        y={y}
        // visible={observer.pipe(map(({intersects})=>intersects))}
        width={width} 
        height={height}
       
       // style={{background:'#ff00FF'}}
        >
        <Cache 
            x={x}
            y={y}
            width={width} 
            height={height}
        >
        <Mesh
            // mesh={isInStage}
            style={{
                overflow:'hidden',
            }}
            //isInStage={true}
            y={0}
            src={src}
            width={width} 
            height={height}
            
           
        />
        </Cache>
        </div>
      
        </AnimatedReactBeeldBendFilter$>
        
        </div>)
}
// const ImageBendHookUse = ({x,y,src,hover,width,height}) =>
// {
  
//     const [observer,setTarget] = useIntersectionObservable();
//     // const [observer,setTarget] = useIntersectionObservable();
//     console.log('observerobserverobserver',observer)
//     return <Subscriber observer={observer}>
//         {({observer={}})=>{
//             console.log('Subscriber:intersects',observer)
//         return (<AnimatedReactBeeldBendFilter
//         transition={'scale 300ms springFast, tension 300ms springSmoot'}
//         map={{tension:['tension',x =>clamp(x/100,-5,5)]}}
//         tension={hover ? 100 : 0}
//         // scale={observer.map(({intersects})=>({x:1,y: intersects ? 1 :2}))}
//         // scale={observer.startWith({x:1,y:1}).map((x)=>({x:1,y:1}))}
//        scale={{x:1,y: observer.intersects ? 1 :2}}   
//         >
//         <div
//         ref={setTarget}
//         x={x}
//         y={y-100}
//         width={width} 
//         height={height+200}
//         // style={{background:intersects?'#ff00FF':'#ffff00'}}
//         >
//         <MeshMoize
//             // mesh={isInStage}
//             style={{
//                 overflow:'hidden',
//             }}
//             isInStage={true}
//             y={100}
//             src={src}
//             width={width} 
//             height={height} 
//         />
//         </div>
//         </AnimatedReactBeeldBendFilter>)
//         }}
//     </Subscriber>
//     return (
//     <AnimatedReactBeeldBendFilter$
//         transition={'scale 300ms springFast, tension 300ms springSmoot'}
//         map={{tension:['tension',x =>clamp(x/100,-5,5)]}}
//         tension={hover ? 100 : 0}
//         scale={observer.map(({intersects})=>({x:1,y: intersects ? 1 :2}))}
//         // scale={observer.startWith({x:1,y:1}).map((x)=>({x:1,y:1}))}
//        // scale={{x:1,y: intersects ? 1 :2}}   
//         >
//         <div
//         ref={setTarget}
//         x={x}
//         y={y-100}
//         width={width} 
//         height={height+200}
//         // style={{background:intersects?'#ff00FF':'#ffff00'}}
//         >
//         <Cache 
//             x={x}
//             y={y-100}
//             width={width} 
//             height={height+200}
//         ><MeshMoize
//             // mesh={isInStage}
//             style={{
//                 overflow:'hidden',
//             }}
//             isInStage={true}
//             y={100}
//             src={src}
//             width={width} 
//             height={height} 
//         />
//         </Cache>
//         </div>
//         </AnimatedReactBeeldBendFilter$>)
// }

// const ImageBendHookUse = ({x,y,src,hover,width,height}) =>
// {
//     const [ref,setRef] = useRef();
//     const [{intersects}={}]=useIntersectionObservable(ref)


//     console.log('interStects',intersects)
//     return (
//     <AnimatedReactBeeldBendFilter
//         transition={'scale 300ms springFast, tension 300ms springSmoot'}
//         map={{tension:['tension',x =>clamp(x/100,-5,5)]}}
//         tension={hover ? 100 : 0}
//         scale={{x:1,y: intersects ? 1 :2}}   
//         >
//         <div
//         ref={setRef}
//         x={x}
//         y={y-100}
//         width={width} 
//         height={height+200}
//         // style={{background:intersects?'#ff00FF':'#ffff00'}}
//         >
//         <Cache 
//             x={x}
//             y={y-100}
//             width={width} 
//             height={height+200}
//         ><MeshMoize
//             // mesh={isInStage}
//             style={{
//                 overflow:'hidden',
//             }}
//             isInStage={true}
//             y={100}
//             src={src}
//             width={width} 
//             height={height} 
//         />
//         </Cache>
//         </div>
//         </AnimatedReactBeeldBendFilter>)
// }

ImageBendHookUse.defaultProps = {
    width:200,
    height:800,
    hover:false,
    visible:true,
}

// export default Hover()(moize.react(ImageBendHookUse));
export default rxjsHooks()((ImageBendHookUse));


class Cache extends React.Component{
    shouldComponentUpdate(nextProps,nextState){

      const arr2 = ["children"];
      const r2 =  shallowequal(omit(nextProps,arr2),omit(this.props,arr2)) === false
      return r2;
  
    }
    render(){
      const {children} = this.props
      return  React.Children.map(children, child =>  
        React.cloneElement(child,{
            ...child.props,
        },child.props.children))
    }
  }`

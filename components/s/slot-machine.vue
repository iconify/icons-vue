<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tg5zftdoh.css';
import '../../css/n/ne1vyxsdk.css';
import '../../css/z/z20olk76q.css';
import '../../css/b/bj-i32cfk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tg5zftdoh"/><path class="ne1vyxsdk"/><line x1="2.75" x2="17.25" y1="16.5" y2="16.5"/><line x1="2.75" x2="17.25" y1="8" y2="8"/><path class="z20olk76q"/><circle class="bj-i32cfk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:slot-machine" /></template>

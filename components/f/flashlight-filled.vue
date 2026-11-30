<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/f/fa4ooobca.css';
import '../../css/f/f-qhmlbsc.css';
import '../../css/q/qdeqmxbxj.css';
import '../../css/j/jwdtrs73e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGoHaPSR6T" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="fa4ooobca"/><path class="f-qhmlbsc"/></mask><g mask="url(#SVGoHaPSR6T)"><path class="qdeqmxbxj"/><path class="jwdtrs73e"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:flashlight-filled" /></template>

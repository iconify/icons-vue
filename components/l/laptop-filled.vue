<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/w/wk_0fbc3v.css';
import '../../css/v/v_6ttmy3i.css';
import '../../css/g/gyup-xbtl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGUgNCOdlO" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="wk_0fbc3v"/></mask><g mask="url(#SVGUgNCOdlO)"><path class="v_6ttmy3i"/><path class="gyup-xbtl"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:laptop-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/o/on7zzb94y.css';
import '../../css/v/vn0-hnbjj.css';
import '../../css/y/ya63gjbgo.css';
import '../../css/j/j14uf_bjj.css';
import '../../css/l/l2xogla2k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="on7zzb94y"/><path class="vn0-hnbjj"/><path class="ya63gjbgo"/><path class="j14uf_bjj"/><path class="l2xogla2k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:drafting-compass-duotone" /></template>

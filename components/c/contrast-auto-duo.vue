<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m_e6k-bzj.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jgeo-vbgz.css';
import '../../css/v/vsilldbdk.css';
import '../../css/w/wu67vab_z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m_e6k-bzj secondary"/><g class="dt0cm9dhy primary"><path class="jgeo-vbgz"/><path class="vsilldbdk"/><path class="wu67vab_z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:contrast-auto-duo" /></template>

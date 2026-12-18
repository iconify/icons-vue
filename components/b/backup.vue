<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yeh3lkbxm.css';
import '../../css/k/kak11ccsf.css';
import '../../css/a/aptyi86hr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yeh3lkbxm"/><path class="kak11ccsf"/><path class="aptyi86hr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:backup" /></template>

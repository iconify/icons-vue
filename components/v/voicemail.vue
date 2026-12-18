<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/odc7cobwc.css';
import '../../css/j/jkd__o1fl.css';
import '../../css/o/oh-a85bpt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="odc7cobwc"/><path class="jkd__o1fl"/><path class="oh-a85bpt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:voicemail" /></template>

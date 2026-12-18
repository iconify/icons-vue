<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/a/aubzk2bmw.css';
import '../../css/y/yzm7qgzfr.css';
import '../../css/d/dipg53bkf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="aubzk2bmw"/><path class="yzm7qgzfr"/><path class="dipg53bkf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:volume-high" /></template>

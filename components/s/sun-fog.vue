<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/ui2b26b5w.css';
import '../../css/k/kpzwsbhme.css';
import '../../css/f/fa9oatbga.css';
import '../../css/s/sib4j742x.css';
import '../../css/j/jipwl4pgn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ui2b26b5w"/><path class="kpzwsbhme"/><path class="fa9oatbga"/><path class="sib4j742x"/><path class="jipwl4pgn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:sun-fog" /></template>

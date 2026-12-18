<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/adm5quhcn.css';
import '../../css/d/dsdv4u-lo.css';
import '../../css/b/b10w_8bnw.css';
import '../../css/a/a1u3edbow.css';
import '../../css/q/qwag-nbfa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="adm5quhcn"/><path class="dsdv4u-lo"/><path class="b10w_8bnw"/><path class="a1u3edbow"/><path class="qwag-nbfa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:cube-add" /></template>

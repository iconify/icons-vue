<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hld99_z5r.css';
import '../../css/j/jnkqekgzy.css';
import '../../css/j/jlyr9zb8i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hld99_z5r"/><path class="jnkqekgzy"/><path class="jlyr9zb8i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:card-check-2" /></template>

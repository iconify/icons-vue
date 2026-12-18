<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ic5f75rby.css';
import '../../css/c/cpq-kk38s.css';
import '../../css/j/jksu-ji1z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ic5f75rby"/><circle class="cpq-kk38s"/><circle class="jksu-ji1z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-moon-hail" /></template>

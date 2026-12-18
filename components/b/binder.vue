<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wrdcgcu4a.css';
import '../../css/n/np5-m8bdl.css';
import '../../css/k/km8emob2x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="wrdcgcu4a"/><rect class="np5-m8bdl"/><circle class="km8emob2x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:binder" /></template>

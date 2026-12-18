<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v6kxe8b5f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="v6kxe8b5f"/><line x1="3.5" x2="20.5" y1="12" y2="12"/><line x1="12" x2="12" y1="3.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:border-all" /></template>

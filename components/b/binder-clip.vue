<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t14sq31pa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t14sq31pa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:binder-clip" /></template>

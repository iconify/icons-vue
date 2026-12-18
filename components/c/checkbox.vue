<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jphw9-8dw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<rect class="jphw9-8dw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:checkbox" /></template>

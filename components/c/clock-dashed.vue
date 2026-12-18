<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/acvdr3b-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="acvdr3b-o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:clock-dashed" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g11dl_v0i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g11dl_v0i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cpr" /></template>

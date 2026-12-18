<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kyowuacvp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<rect class="kyowuacvp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:square" /></template>

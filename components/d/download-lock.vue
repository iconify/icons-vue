<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gci3rrbxs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gci3rrbxs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:download-lock" /></template>

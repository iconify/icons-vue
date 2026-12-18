<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/alrf3jc-g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="alrf3jc-g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:approximately-equal" /></template>

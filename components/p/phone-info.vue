<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i-j2mabku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i-j2mabku"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-info" /></template>

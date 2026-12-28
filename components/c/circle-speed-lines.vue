<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nf035bbus.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nf035bbus"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:circle-speed-lines" /></template>

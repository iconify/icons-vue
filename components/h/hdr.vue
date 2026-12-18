<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wcl0yfb7y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wcl0yfb7y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hdr" /></template>

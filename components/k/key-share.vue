<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g21axu9yc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g21axu9yc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:key-share" /></template>

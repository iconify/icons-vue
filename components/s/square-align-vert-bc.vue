<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mbuf-9hri.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mbuf-9hri"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-align-vert-bc" /></template>

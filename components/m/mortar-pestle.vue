<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xspfvcbap.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xspfvcbap"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:mortar-pestle" /></template>

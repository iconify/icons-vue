<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jzd6w9bws.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jzd6w9bws"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wallet-x" /></template>

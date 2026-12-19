<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qk5nfrzuf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qk5nfrzuf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:circuit-relay-solid" /></template>

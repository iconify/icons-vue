<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m0uamhbub.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m0uamhbub"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chevron-up" /></template>

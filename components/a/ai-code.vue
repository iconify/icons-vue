<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nip06c-bo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nip06c-bo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ai-code" /></template>

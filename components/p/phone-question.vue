<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/if7zumwgw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="if7zumwgw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-question" /></template>

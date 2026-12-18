<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m_p54db7j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m_p54db7j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-link" /></template>

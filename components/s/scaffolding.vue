<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m_8zk345b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m_8zk345b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:scaffolding" /></template>

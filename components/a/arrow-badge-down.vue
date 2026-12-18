<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ihehx5bax.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ihehx5bax"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-badge-down" /></template>

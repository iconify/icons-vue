<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/at8i007ff.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="at8i007ff"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-link" /></template>

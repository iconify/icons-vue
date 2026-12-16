<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qedyv2brh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qedyv2brh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shoe-gloss" /></template>

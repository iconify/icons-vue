<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nzs4twbvh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nzs4twbvh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:necklace" /></template>

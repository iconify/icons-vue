<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wxjqbz5xq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wxjqbz5xq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:pentagon-x-filled" /></template>

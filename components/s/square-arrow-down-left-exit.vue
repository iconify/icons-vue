<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/puwzxqbli.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="puwzxqbli"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:square-arrow-down-left-exit" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fu3gq8zgy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fu3gq8zgy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:headphones" /></template>

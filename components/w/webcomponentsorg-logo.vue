<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nuwoiwmqh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nuwoiwmqh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:webcomponentsorg-logo" /></template>

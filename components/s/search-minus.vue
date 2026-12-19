<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/di80aeoro.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="di80aeoro"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-minus" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/afgvl0bdb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="afgvl0bdb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:album-arrow-down" /></template>

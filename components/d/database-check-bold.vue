<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f18c841fk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="f18c841fk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:database-check-bold" /></template>

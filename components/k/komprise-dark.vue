<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kx8zws_hx.css';
import '../../css/d/djlkcqb0v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="kx8zws_hx"/><path class="djlkcqb0v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:komprise-dark" /></template>

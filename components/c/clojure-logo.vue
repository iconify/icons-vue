<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zf6rgybvr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zf6rgybvr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clojure-logo" /></template>

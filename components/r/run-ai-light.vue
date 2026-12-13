<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/odgsxfedr.css';
import '../../css/z/zfdvc3afk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="odgsxfedr"/><path class="zfdvc3afk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:run-ai-light" /></template>

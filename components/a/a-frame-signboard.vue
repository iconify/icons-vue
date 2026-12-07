<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yd7kc3bbb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="yd7kc3bbb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:a-frame-signboard" /></template>

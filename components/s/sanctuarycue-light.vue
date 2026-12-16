<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hr2h96b4x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="hr2h96b4x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:sanctuarycue-light" /></template>

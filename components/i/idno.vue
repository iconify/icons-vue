<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jcfgndb5g.css';
import '../../css/y/ysnteib0u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<rect class="jcfgndb5g"/><path class="ysnteib0u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:idno" /></template>

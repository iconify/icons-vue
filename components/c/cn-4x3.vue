<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vhcyn02em.css';
import '../../css/b/bhun4bgzi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="vhcyn02em"/><path class="bhun4bgzi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:cn-4x3" /></template>

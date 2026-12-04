<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipp724bti.css';
import '../../css/d/dhhb48b2c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ipp724bti"/><path class="dhhb48b2c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:mailcheap" /></template>

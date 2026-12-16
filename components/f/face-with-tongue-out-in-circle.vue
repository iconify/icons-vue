<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ih0iwjbtc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ih0iwjbtc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:face-with-tongue-out-in-circle" /></template>

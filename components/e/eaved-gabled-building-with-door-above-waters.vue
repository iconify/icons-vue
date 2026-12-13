<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zsbb3ckyr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="zsbb3ckyr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:eaved-gabled-building-with-door-above-waters" /></template>

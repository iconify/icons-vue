<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uue8rjbwb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="uue8rjbwb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:thingport-light" /></template>

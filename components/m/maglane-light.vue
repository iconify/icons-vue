<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y_6-ehbzw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="y_6-ehbzw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:maglane-light" /></template>

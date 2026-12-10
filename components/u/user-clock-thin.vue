<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q0o6zus_h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="q0o6zus_h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:user-clock-thin" /></template>

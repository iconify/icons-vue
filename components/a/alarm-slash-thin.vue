<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j0rd0hz_f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="j0rd0hz_f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-slash-thin" /></template>

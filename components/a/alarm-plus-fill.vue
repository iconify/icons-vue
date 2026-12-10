<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p2rc6rbjk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="p2rc6rbjk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-plus-fill" /></template>

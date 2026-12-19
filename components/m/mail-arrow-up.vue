<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kb92fc1ux.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kb92fc1ux"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mail-arrow-up" /></template>

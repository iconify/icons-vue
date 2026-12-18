<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k171vibgr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k171vibgr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:wallet" /></template>

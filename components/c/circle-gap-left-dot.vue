<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/obov7lbbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="obov7lbbi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-gap-left-dot" /></template>

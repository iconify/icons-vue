<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dydfzhyzz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dydfzhyzz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-sick-filled" /></template>

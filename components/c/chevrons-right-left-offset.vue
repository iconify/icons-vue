<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uzjhwojkr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uzjhwojkr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:chevrons-right-left-offset" /></template>

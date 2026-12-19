<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yqv0ng3cb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yqv0ng3cb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lightning-2" /></template>

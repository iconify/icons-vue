<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lfodpcckw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lfodpcckw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token:woo" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/il7wgu_pw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="il7wgu_pw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:contrast-auto-solid" /></template>

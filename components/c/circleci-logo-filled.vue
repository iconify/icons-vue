<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rrxvlgbsh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rrxvlgbsh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:circleci-logo-filled" /></template>

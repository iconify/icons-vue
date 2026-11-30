<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w93ntxscc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w93ntxscc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rescript-logo-filled" /></template>

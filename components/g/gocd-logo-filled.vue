<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t-r1geahg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t-r1geahg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gocd-logo-filled" /></template>

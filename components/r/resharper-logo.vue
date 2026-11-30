<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/awp61c_sk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="awp61c_sk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:resharper-logo" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ecjguczus.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ecjguczus"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fluentd-logo-filled" /></template>

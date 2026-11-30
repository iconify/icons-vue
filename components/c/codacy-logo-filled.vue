<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eye1arb-d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eye1arb-d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codacy-logo-filled" /></template>

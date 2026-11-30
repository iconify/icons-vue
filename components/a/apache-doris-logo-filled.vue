<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ek6j4abjl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ek6j4abjl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-doris-logo-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aw8katxcb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aw8katxcb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hibernate-logo-filled" /></template>

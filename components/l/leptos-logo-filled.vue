<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hh13_cbwl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hh13_cbwl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:leptos-logo-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o2nkx6b_v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o2nkx6b_v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:html5-logo-filled" /></template>

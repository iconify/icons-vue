<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ncu6jlqqs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ncu6jlqqs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:super-user-logo-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tak-occxb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tak-occxb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nuget-logo-filled" /></template>

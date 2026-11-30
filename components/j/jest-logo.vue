<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ano_ok4yu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ano_ok4yu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:jest-logo" /></template>

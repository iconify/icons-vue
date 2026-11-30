<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bsg43yrgz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bsg43yrgz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-superset-logo" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aw3ih3bkc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aw3ih3bkc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gcore-logo" /></template>

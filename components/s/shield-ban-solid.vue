<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jf3_be3eg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jf3_be3eg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shield-ban-solid" /></template>

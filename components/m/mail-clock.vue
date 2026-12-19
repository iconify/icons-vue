<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bopw6rbqw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bopw6rbqw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mail-clock" /></template>

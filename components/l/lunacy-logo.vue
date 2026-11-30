<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uyi4w-bxw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uyi4w-bxw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lunacy-logo" /></template>

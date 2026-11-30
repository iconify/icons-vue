<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t6dt08u9i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t6dt08u9i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:oceanbase-logo-filled" /></template>

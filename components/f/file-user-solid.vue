<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fxtmoeb7c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fxtmoeb7c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-user-solid" /></template>

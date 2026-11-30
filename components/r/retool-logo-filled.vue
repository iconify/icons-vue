<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zjznmkl-c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zjznmkl-c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:retool-logo-filled" /></template>

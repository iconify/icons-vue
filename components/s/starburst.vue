<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s_ty5t6xu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s_ty5t6xu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:starburst" /></template>

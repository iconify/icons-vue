<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vl_pnt2au.css';
import '../../css/s/swznl7bnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vl_pnt2au"/><path class="swznl7bnd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:openai-contrast" /></template>

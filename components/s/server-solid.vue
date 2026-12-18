<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i0si3zi6z.css';
import '../../css/c/ci35j_dvm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="i0si3zi6z"/><path clip-rule="evenodd" class="ci35j_dvm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:server-solid" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x_81_mbse.css';
import '../../css/b/be22pchdm.css';
import '../../css/c/cwa3czx0t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x_81_mbse"/><path class="be22pchdm"/><path class="cwa3czx0t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layout-grid-stack-down" /></template>

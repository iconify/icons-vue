<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tme-a3bop.css';
import '../../css/v/varaxet8c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tme-a3bop"/><path class="varaxet8c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:shield-check-duo-solid" /></template>

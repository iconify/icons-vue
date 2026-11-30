<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ohz0j5bwm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ohz0j5bwm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:keycloak-logo" /></template>

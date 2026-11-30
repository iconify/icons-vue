<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pmrmoz_kp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pmrmoz_kp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:inertia-logo" /></template>

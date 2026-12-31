<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ee_eefcsx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ee_eefcsx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:zfs-rent-light" /></template>

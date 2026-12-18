<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rsexsk2ez.css';
import '../../css/g/gr-mi6btv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="rsexsk2ez"/><path clip-rule="evenodd" class="gr-mi6btv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:building-apartment-two-duo-solid" /></template>

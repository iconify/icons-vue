<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/ty62rdbml.css';
import '../../css/s/svu2-7bpk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ty62rdbml"/><path clip-rule="evenodd" class="svu2-7bpk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cloud-rain-duo-solid" /></template>

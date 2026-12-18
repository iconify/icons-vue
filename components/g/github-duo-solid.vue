<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qu40oq-fn.css';
import '../../css/i/iqdelubee.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qu40oq-fn"/><path class="iqdelubee"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:github-duo-solid" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rgodokbde.css';
import '../../css/e/exi9gbdcu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rgodokbde"/><path clip-rule="evenodd" class="exi9gbdcu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:calendar-filled-solid" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/ddv9cx5id.css';
import '../../css/l/lkhe0zbla.css';
import '../../css/v/v5yh7zb2h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ddv9cx5id"/><path clip-rule="evenodd" class="lkhe0zbla"/><path class="v5yh7zb2h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:ball-football-solid" /></template>

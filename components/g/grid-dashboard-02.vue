<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u0okv1bph.css';
import '../../css/i/iow8fkbta.css';
import '../../css/i/it0ia9ref.css';
import '../../css/n/njsq2ygkf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u0okv1bph"/><path class="iow8fkbta"/><path class="it0ia9ref"/><path class="njsq2ygkf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:grid-dashboard-02" /></template>

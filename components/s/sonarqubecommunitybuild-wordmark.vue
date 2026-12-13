<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aisj_acap.css';
import '../../css/m/mwm0_g2qv.css';
import '../../css/u/ufpv1kz3q.css';
import '../../css/a/agk8wicok.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="aisj_acap"/><path class="mwm0_g2qv"/><path class="ufpv1kz3q"/><path class="agk8wicok"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:sonarqubecommunitybuild-wordmark" /></template>
